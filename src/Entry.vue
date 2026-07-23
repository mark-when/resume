<script setup lang="ts">
import type { Block, Event, Image } from "@markwhen/parser";
import type { Eventy } from "@markwhen/parser";
import { LINK_REGEX, AT_REGEX } from "@markwhen/parser";
import { computed } from "vue";

function addHttpIfNeeded(s: string): string {
  if (
    s.startsWith("http://") ||
    s.startsWith("https://") ||
    s.startsWith("/")
  ) {
    return s;
  }
  return `http://${s}`;
}

function toInnerHtml(s: string): string {
  return s
    .replace(/<|>/g, (match) => {
      if (match === "<") {
        return "<span><</span>";
      }
      return "<span>></span>";
    })
    .replace(LINK_REGEX, (substring, linkText, link) => {
      return `<a class="underline" href="${addHttpIfNeeded(
        link
      )}">${linkText}</a>`;
    })
    .replace(/&/g, "&amp;")
    .replace(AT_REGEX, (substring, at) => {
      return `<a class="underline" href="/${at}">@${at}</a>`;
    })
    .replace(/#\s+(.+)/, (s, headerText) => {
      return `<h2 class="text-lg font-bold">${headerText}</h2>`;
    });
}

const props = defineProps<{ entry: Event }>();

const supplemental = computed(() => props.entry.supplemental);
const image = computed(
  () => supplemental.value.find((s) => s.type === "image") as Image | undefined
);
const firstText = computed(
  () => supplemental.value.find((s) => s.type === "text") as Block | undefined
);
const location = computed(
  () => props.entry.properties.locations?.[0] ?? props.entry.properties.location
);
const items = computed(() =>
  supplemental.value.filter((s) => s.type === "listItem")
);
</script>

<template>
  <div class="flex flex-col gap-2">
    <div class="flex flex-row gap-3 items-center">
      <img
        v-if="image"
        :src="image.link"
        :alt="image.altText"
        class="rounded h-8 w-8"
      />
      <div class="flex flex-col justify-center w-full">
        <div class="flex flex-row">
          <h1
            class="font-semibold text-slate-800 dark:text-slate-200"
            v-if="!entry.firstLine.restTrimmed"
          >
            [title]
          </h1>
          <h1
            class="font-semibold text-slate-800 dark:text-slate-200"
            v-html="toInnerHtml(entry.firstLine.restTrimmed)"
          ></h1>
          <h2 class="ml-auto text-sm text-slate-500 dark:text-slate-400">
            {{ entry.firstLine.datePart }}
          </h2>
        </div>
        <div class="flex flex-row gap-1">
          <h2
            class="text-sm dark:text-slate-300"
            v-if="firstText"
            v-html="toInnerHtml(firstText.raw)"
          ></h2>
          <h2
            class="text-sm text-slate-500 dark:text-slate-400"
            v-if="location"
          >
            ·
          </h2>
          <h2
            class="text-sm text-slate-500 dark:text-slate-400"
            v-if="location"
          >
            {{ location }}
          </h2>
        </div>
      </div>
    </div>
    <div class="flex flex-row gap-3">
      <div class="flex flex-col gap-1 dark:text-slate-300">
        <p
          class=""
          v-for="item in items"
          v-html="toInnerHtml((item as Block).raw)"
          style="font-size: 95%"
        ></p>
      </div>
    </div>
  </div>
</template>

<style scoped></style>

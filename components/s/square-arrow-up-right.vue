<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9tr6bcfx.css';
import '../../css/a/a0devuk2u.css';
import '../../css/h/hksb7nb6x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="a0devuk2u"/><path transform="matrix(.5 0 0 .5 6 6)" class="hksb7nb6x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:square-arrow-up-right" /></template>

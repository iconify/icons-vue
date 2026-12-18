<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y9tr6bcfx.css';
import '../../css/f/f5qyb8bvy.css';
import '../../css/c/cg7vlfvfy.css';
import '../../css/y/ytgi3k7su.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="y9tr6bcfx"><path class="f5qyb8bvy"/><path class="cg7vlfvfy"/><path class="ytgi3k7su"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:warning-hexagon" /></template>

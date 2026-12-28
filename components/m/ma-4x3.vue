<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g74m3rybx.css';
import '../../css/z/z4vf1fb_t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="g74m3rybx"/><path class="z4vf1fb_t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:ma-4x3" /></template>

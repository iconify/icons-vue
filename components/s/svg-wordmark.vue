<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ifjlh73xl.css';
import '../../css/f/f2_f73b0x.css';
import '../../css/l/labt_7zmo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ifjlh73xl"/><path class="f2_f73b0x"/><path class="labt_7zmo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:svg-wordmark" /></template>

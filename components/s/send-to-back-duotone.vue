<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b74iemb1y.css';
import '../../css/i/i7axjte4a.css';
import '../../css/w/wdgjwkoiq.css';
import '../../css/j/j24ug9umv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="b74iemb1y"/><path class="i7axjte4a"/><path class="b74iemb1y"/><path class="i7axjte4a"/><path class="wdgjwkoiq"/><path class="j24ug9umv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:send-to-back-duotone" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nrj6p8qat.css';
import '../../css/x/xdczaab5t.css';
import '../../css/p/pgtge6bms.css';
import '../../css/l/lrjefpc6z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="xdczaab5t"/><path class="pgtge6bms"/><path class="lrjefpc6z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:snowflake-sun" /></template>

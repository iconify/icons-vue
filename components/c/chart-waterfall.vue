<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sv7ay2bxn.css';
import '../../css/z/zbz4ekbcs.css';
import '../../css/l/lujdzoqdx.css';
import '../../css/p/psss0jqnb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="sv7ay2bxn"><path class="wm-shadow zbz4ekbcs"/><path class="lujdzoqdx wm-shadow"/><path class="psss0jqnb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:chart-waterfall" /></template>

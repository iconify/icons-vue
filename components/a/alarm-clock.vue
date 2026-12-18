<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vbgv5hbgu.css';
import '../../css/a/ag0qfytky.css';
import '../../css/x/xhfw6zb5d.css';
import '../../css/r/rzd9cecwc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vbgv5hbgu"/><path class="ag0qfytky"/><path class="xhfw6zb5d"/><path class="rzd9cecwc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:alarm-clock" /></template>

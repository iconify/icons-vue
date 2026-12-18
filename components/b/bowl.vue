<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rmr24lb9c.css';
import '../../css/s/sgit19u-y.css';
import '../../css/m/m9zkh0v4x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rmr24lb9c"/><path class="sgit19u-y"/><path class="m9zkh0v4x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:bowl" /></template>

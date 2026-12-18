<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fcay35dff.css';
import '../../css/o/oj_ni1jof.css';
import '../../css/a/a1e46vbik.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fcay35dff"/><path class="oj_ni1jof"/><path class="a1e46vbik"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:mail-check" /></template>

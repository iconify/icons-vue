<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hhua-gz3s.css';
import '../../css/z/zrfaydb3z.css';
import '../../css/g/gs4yt5b2c.css';
import '../../css/o/oxhs_p4zw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hhua-gz3s"/><path class="zrfaydb3z"/><path class="gs4yt5b2c"/><path class="oxhs_p4zw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:documents" /></template>

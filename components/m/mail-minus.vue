<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nh_9mxbcb.css';
import '../../css/p/ppjtsbbch.css';
import '../../css/a/a1u3edbow.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="nh_9mxbcb"/><path class="ppjtsbbch"/><path class="a1u3edbow"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:mail-minus" /></template>

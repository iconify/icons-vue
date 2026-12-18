<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f42yyob3l.css';
import '../../css/r/r-65bobnl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="f42yyob3l"/><path class="r-65bobnl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:kloudkit-looking-glass" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hq50c9upk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hq50c9upk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:snowboard-gloss" /></template>

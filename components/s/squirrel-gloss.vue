<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/ycz-brbtk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-k ycz-brbtk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:squirrel-gloss" /></template>

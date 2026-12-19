<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lt0lccbnk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lt0lccbnk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:lightning" /></template>

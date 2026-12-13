<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aui-y0e3t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aui-y0e3t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:triangle-exclamation" /></template>

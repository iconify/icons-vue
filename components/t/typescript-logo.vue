<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/yy6pribbg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="yy6pribbg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:typescript-logo" /></template>

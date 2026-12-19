<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ilb7ekrni.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ilb7ekrni"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-heart" /></template>

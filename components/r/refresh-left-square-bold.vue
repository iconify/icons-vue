<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p49yqwo6t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p49yqwo6t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:refresh-left-square-bold" /></template>

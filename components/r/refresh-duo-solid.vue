<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ao6ff-bwq.css';
import '../../css/i/i2vl4pb5z.css';
import '../../css/i/idfgftb5x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ao6ff-bwq"/><path clip-rule="evenodd" class="i2vl4pb5z"/><path clip-rule="evenodd" class="idfgftb5x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:refresh-duo-solid" /></template>

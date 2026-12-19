<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bq36i9bwc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bq36i9bwc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gear" /></template>

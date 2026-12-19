<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v3eyay5_t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v3eyay5_t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:border-top-right" /></template>

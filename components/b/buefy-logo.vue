<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wdotu4b3m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wdotu4b3m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:buefy-logo" /></template>

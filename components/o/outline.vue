<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wif7t3b6f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wif7t3b6f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="uil:outline" /></template>

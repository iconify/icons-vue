<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wv041936k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wv041936k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:ai-skill" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/akmit_ede.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="akmit_ede"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:sort-arrow-down-z-a" /></template>

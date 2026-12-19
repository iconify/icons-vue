<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aag-7kbpg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aag-7kbpg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:git-pull-request-arrow" /></template>

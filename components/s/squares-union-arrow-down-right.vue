<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aan-czboe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aan-czboe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:squares-union-arrow-down-right" /></template>

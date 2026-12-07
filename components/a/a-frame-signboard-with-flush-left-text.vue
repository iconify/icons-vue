<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xxmu-uqoc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="xxmu-uqoc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:a-frame-signboard-with-flush-left-text" /></template>

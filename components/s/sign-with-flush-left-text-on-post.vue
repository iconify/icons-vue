<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hgu33rbzq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="hgu33rbzq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:sign-with-flush-left-text-on-post" /></template>

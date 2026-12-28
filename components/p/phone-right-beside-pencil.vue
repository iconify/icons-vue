<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q8sypn-vt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":15,"height":15};
const content = `<path class="q8sypn-vt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pinhead:phone-right-beside-pencil" /></template>

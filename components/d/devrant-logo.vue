<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o5j34-lvq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o5j34-lvq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:devrant-logo" /></template>

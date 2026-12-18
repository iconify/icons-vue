<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v56atdb9g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v56atdb9g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:photo-image" /></template>

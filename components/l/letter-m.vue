<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ovv25ebyn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ovv25ebyn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:letter-m" /></template>

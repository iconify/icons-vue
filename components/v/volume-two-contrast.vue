<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r9bnohb6r.css';
import '../../css/k/klufqubgv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="r9bnohb6r"/><path class="klufqubgv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:volume-two-contrast" /></template>

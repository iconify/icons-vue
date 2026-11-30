<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n-_k4ee4n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n-_k4ee4n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:fsharp-logo" /></template>

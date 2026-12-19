<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p9lyivb5x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="p9lyivb5x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:containerd-wordmark" /></template>

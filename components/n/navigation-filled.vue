<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pbss6qovq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pbss6qovq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:navigation-filled" /></template>

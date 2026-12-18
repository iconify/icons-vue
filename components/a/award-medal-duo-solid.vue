<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rbqe4xb4p.css';
import '../../css/i/igmt3dtoc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rbqe4xb4p"/><path class="igmt3dtoc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:award-medal-duo-solid" /></template>

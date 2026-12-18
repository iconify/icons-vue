<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lusm7j3qs.css';
import '../../css/r/rnk73bcbo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lusm7j3qs"/><path class="rnk73bcbo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:wallet-contrast" /></template>

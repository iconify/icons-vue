<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n4ylghbpm.css';
import '../../css/n/npqzqub_t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n4ylghbpm"/><path class="npqzqub_t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medicine-pill-capsule-duo-stroke" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/py8bvd_tx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="py8bvd_tx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:alert-triangle-solid" /></template>

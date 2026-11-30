<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fhm_9qb1o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fhm_9qb1o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:k3s-logo" /></template>

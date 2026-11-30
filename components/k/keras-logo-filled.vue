<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q-peracsg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q-peracsg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:keras-logo-filled" /></template>

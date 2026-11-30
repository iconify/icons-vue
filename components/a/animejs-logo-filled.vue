<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uq6oo6k_t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uq6oo6k_t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:animejs-logo-filled" /></template>

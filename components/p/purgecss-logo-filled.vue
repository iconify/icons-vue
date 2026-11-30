<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ucu_lkiih.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ucu_lkiih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:purgecss-logo-filled" /></template>

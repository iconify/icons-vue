<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/to04ncbgh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="to04ncbgh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nx-logo" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z_em6wbea.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z_em6wbea"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:bigcommerce-logo" /></template>

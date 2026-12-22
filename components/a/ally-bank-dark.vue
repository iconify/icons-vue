<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pngt6hb5c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":300,"height":171};
const content = `<path class="pngt6hb5c"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="thesvg-color:ally-bank-dark" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m69bsdb-m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m69bsdb-m"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crown-winner-king" /></template>

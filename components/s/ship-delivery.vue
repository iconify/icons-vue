<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/erq4axbio.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="erq4axbio"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:ship-delivery" /></template>

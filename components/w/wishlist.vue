<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ez_j__b3x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ez_j__b3x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:wishlist" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a4yv1ibnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a4yv1ibnd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:crypto-currency-bitcoin" /></template>

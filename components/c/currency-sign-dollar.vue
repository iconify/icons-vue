<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ea2suvouv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ea2suvouv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:currency-sign-dollar" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cobqbgd5u.css';
import '../../css/s/senfi6bto.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cobqbgd5u"/><path class="senfi6bto"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:vision-pro-contrast" /></template>

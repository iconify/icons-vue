<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c2itqbcvm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c2itqbcvm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:home-simple-solid" /></template>

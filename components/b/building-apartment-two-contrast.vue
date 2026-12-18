<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/loq915xua.css';
import '../../css/i/ishijgmaa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="loq915xua"/><path class="ishijgmaa"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:building-apartment-two-contrast" /></template>

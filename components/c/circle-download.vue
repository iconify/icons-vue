<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tm0wl8bmr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tm0wl8bmr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-download" /></template>

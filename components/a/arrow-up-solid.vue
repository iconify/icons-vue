<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iq-nxga1i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iq-nxga1i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-up-solid" /></template>

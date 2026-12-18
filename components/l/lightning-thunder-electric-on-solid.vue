<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i_zf9tbju.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i_zf9tbju"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:lightning-thunder-electric-on-solid" /></template>

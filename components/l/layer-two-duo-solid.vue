<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ajmb4acha.css';
import '../../css/k/kes5xqbrn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ajmb4acha"/><path class="kes5xqbrn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layer-two-duo-solid" /></template>

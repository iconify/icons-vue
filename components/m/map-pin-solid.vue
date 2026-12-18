<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pu86t4tkm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="pu86t4tkm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:map-pin-solid" /></template>

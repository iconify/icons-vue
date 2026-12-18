<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n1cce7bzs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n1cce7bzs"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:wallet-solid" /></template>

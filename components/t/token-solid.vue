<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xoyg0lbiu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xoyg0lbiu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:token-solid" /></template>

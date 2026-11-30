<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g6f37-bhn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g6f37-bhn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ethers-logo" /></template>

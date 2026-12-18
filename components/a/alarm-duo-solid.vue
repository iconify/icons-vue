<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pca9qnbxt.css';
import '../../css/a/am1rk0b6b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pca9qnbxt"/><path class="am1rk0b6b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:alarm-duo-solid" /></template>

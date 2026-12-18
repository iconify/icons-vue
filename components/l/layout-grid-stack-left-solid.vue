<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xh9d8p9xa.css';
import '../../css/k/kiazfcdau.css';
import '../../css/a/acj3kwbci.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xh9d8p9xa"/><path class="kiazfcdau"/><path class="acj3kwbci"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:layout-grid-stack-left-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kf_sedcdg.css';
import '../../css/z/zr3m0j8kt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="kf_sedcdg"/><path clip-rule="evenodd" class="zr3m0j8kt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:database-duo-solid" /></template>

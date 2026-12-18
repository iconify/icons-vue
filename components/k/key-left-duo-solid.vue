<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eimgb1brm.css';
import '../../css/z/zvow3jbvq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eimgb1brm"/><path class="zvow3jbvq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:key-left-duo-solid" /></template>

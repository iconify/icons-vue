<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/ld7t1ccyz.css';
import '../../css/g/gh61zbmud.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ld7t1ccyz"/><path class="gh61zbmud"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:purse-bag-duo-solid" /></template>

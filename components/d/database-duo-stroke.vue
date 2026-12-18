<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/miu4g5bdd.css';
import '../../css/c/c2szncbdo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="miu4g5bdd"/><path class="c2szncbdo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:database-duo-stroke" /></template>

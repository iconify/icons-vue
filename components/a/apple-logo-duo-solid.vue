<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cdzablb1r.css';
import '../../css/h/h896--bkz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cdzablb1r"/><path class="h896--bkz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:apple-logo-duo-solid" /></template>

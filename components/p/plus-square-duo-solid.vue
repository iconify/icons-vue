<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lr7zz2fgi.css';
import '../../css/x/xk87__e4e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lr7zz2fgi"/><path class="xk87__e4e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:plus-square-duo-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wjqyxhehu.css';
import '../../css/a/a72_vubwk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="wjqyxhehu"/><path class="a72_vubwk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:external-link-square-solid" /></template>

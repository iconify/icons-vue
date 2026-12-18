<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/ztajx6bkd.css';
import '../../css/c/c_nsg19tw.css';
import '../../css/t/t1qbhcb_b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ztajx6bkd"/><path class="c_nsg19tw"/><path class="t1qbhcb_b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:wheelchair-duo-stroke" /></template>

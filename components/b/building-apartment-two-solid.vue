<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mwb_u4bfd.css';
import '../../css/x/xwxc-7vwv.css';
import '../../css/k/k3zs7gbfb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mwb_u4bfd"/><path class="xwxc-7vwv"/><path clip-rule="evenodd" class="k3zs7gbfb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:building-apartment-two-solid" /></template>

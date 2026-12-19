<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ukmtlg8ms.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ukmtlg8ms"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:thorchain-rune-broken" /></template>

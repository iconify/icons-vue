<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t2k2c0rol.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t2k2c0rol"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-asterisk-simple" /></template>

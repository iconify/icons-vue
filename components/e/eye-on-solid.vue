<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fykecccob.css';
import '../../css/r/rgbgd3bes.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fykecccob"/><path clip-rule="evenodd" class="rgbgd3bes"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:eye-on-solid" /></template>

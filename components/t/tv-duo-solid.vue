<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zirun2l6k.css';
import '../../css/y/yas3cjbhw.css';
import '../../css/k/ky97xbx_w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zirun2l6k"/><path class="yas3cjbhw"/><path class="ky97xbx_w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:tv-duo-solid" /></template>

<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x_zjlfn6c.css';
import '../../css/q/qr002p49o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="x_zjlfn6c"/><path clip-rule="evenodd" class="qr002p49o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:toggle-on-duo-solid" /></template>

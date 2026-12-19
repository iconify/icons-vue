<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/z004s5bfd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="z004s5bfd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:char-equal" /></template>

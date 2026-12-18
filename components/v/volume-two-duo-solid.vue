<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a77_92b_h.css';
import '../../css/l/lblthjb5j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="a77_92b_h"/><path class="lblthjb5j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:volume-two-duo-solid" /></template>

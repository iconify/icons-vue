<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rr62cmhnm.css';
import '../../css/k/kcp8j2ngq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rr62cmhnm"/><path class="kcp8j2ngq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:facebook-duo-solid" /></template>

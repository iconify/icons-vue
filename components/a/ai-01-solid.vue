<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/k2ct46i2n.css';
import '../../css/f/fnn_egnku.css';
import '../../css/l/lzn5ewc9i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="k2ct46i2n"/><path class="fnn_egnku"/><path class="lzn5ewc9i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:ai-01-solid" /></template>

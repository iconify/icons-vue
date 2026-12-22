<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ea_0_ubrf.css';
import '../../css/h/hd6apdbdg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ea_0_ubrf"/><path class="hd6apdbdg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:1337x-light" /></template>

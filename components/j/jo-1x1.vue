<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/ma8j-bczz.css';
import '../../css/f/f8yvg6fch.css';
import '../../css/w/w1a9skbdu.css';
import '../../css/l/le4_ebbzx.css';
import '../../css/p/plahtoban.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="ma8j-bczz"/><path class="f8yvg6fch"/><path class="w1a9skbdu"/><path class="le4_ebbzx"/><path class="plahtoban"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:jo-1x1" /></template>

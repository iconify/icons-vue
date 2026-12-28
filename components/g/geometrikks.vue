<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pp-ycybxj.css';
import '../../css/h/hu0sh1bsc.css';
import '../../css/w/w41opccwy.css';
import '../../css/t/tvz9xrbji.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="pp-ycybxj"/><path class="hu0sh1bsc"/><path class="w41opccwy"/><path class="tvz9xrbji"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:geometrikks" /></template>

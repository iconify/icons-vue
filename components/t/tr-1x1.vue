<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hn_8mfart.css';
import '../../css/w/w8mi8_bya.css';
import '../../css/f/fc9q5-gwm.css';
import '../../css/z/zu_t_ob7y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="hn_8mfart"/><circle class="w8mi8_bya"/><circle class="fc9q5-gwm"/><path class="zu_t_ob7y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:tr-1x1" /></template>

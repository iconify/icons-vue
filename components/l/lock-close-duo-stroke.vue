<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jplau3bji.css';
import '../../css/w/wb2c66bvy.css';
import '../../css/o/owq2qzb4r.css';
import '../../css/r/r--_nkbjg.css';
import '../../css/l/l0_l3zgig.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jplau3bji"/><path clip-rule="evenodd" class="wb2c66bvy"/><path class="owq2qzb4r"/><path class="r--_nkbjg"/><path class="l0_l3zgig"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:lock-close-duo-stroke" /></template>

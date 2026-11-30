<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/n/nh-9zpplr.css';
import '../../css/i/ig8k5lhpw.css';
import '../../css/j/jpx2l1bgx.css';
import '../../css/n/nl66y9men.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="nh-9zpplr"/><path class="ig8k5lhpw"/><path class="jpx2l1bgx"/><path class="nh-9zpplr"/><path class="nl66y9men"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:chef-hat-duotone" /></template>

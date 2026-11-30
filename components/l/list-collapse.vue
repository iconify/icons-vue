<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/t/t2o5z2bej.css';
import '../../css/t/tee3b-ble.css';
import '../../css/b/bl1_gunxq.css';
import '../../css/n/nk554-btd.css';
import '../../css/k/kk3-9ab_p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="t2o5z2bej"/><path class="tee3b-ble"/><path class="bl1_gunxq"/><path class="nk554-btd"/><path class="kk3-9ab_p"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:list-collapse" /></template>

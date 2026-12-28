<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xtvlefbra.css';
import '../../css/q/qi19k-lna.css';
import '../../css/t/tu8nkubje.css';
import '../../css/t/t5ntu16pc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="xtvlefbra"/><path class="qi19k-lna"/><path class="tu8nkubje"/><path class="t5ntu16pc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:lr-4x3" /></template>

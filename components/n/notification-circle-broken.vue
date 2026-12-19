<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c0sa_1byi.css';
import '../../css/q/qt2dneb-h.css';
import '../../css/v/vyfji4bej.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c0sa_1byi"/><path class="qt2dneb-h"/><path class="vyfji4bej"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:notification-circle-broken" /></template>

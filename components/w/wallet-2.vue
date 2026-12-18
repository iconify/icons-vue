<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vjh7nkg-h.css';
import '../../css/l/lhd5fgb-p.css';
import '../../css/k/k6ygrzb2m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vjh7nkg-h"/><path class="lhd5fgb-p"/><path class="k6ygrzb2m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:wallet-2" /></template>

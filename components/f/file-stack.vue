<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xn5eo9bqs.css';
import '../../css/x/xmbh1fvjn.css';
import '../../css/m/mqe12abiz.css';
import '../../css/h/hilhyyred.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="xmbh1fvjn"/><path class="mqe12abiz"/><path class="hilhyyred"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:file-stack" /></template>

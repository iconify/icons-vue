<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/br1-_bbeu.css';
import '../../css/t/tk1fo6bip.css';
import '../../css/m/mydt7cn4c.css';
import '../../css/g/gjl19fbpb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="br1-_bbeu"/><path class="tk1fo6bip"/><path class="mydt7cn4c"/><path class="gjl19fbpb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gallery-favorite" /></template>

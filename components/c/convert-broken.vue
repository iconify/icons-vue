<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m8ymmqi4w.css';
import '../../css/n/ngfgobbzu.css';
import '../../css/k/k5bop8bmy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m8ymmqi4w"/><path class="ngfgobbzu"/><path class="k5bop8bmy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:convert-broken" /></template>

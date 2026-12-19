<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gldh0u24r.css';
import '../../css/b/b7l3mub2f.css';
import '../../css/l/lpvyr-bgt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gldh0u24r"/><path class="b7l3mub2f"/><path class="lpvyr-bgt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:security-user-twotone" /></template>

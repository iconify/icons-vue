<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/in1dviszv.css';
import '../../css/p/pw_de1b7i.css';
import '../../css/a/amz3b78zm.css';
import '../../css/d/dgs6n3beq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="in1dviszv"><path class="pw_de1b7i"/><path class="amz3b78zm"/><path class="dgs6n3beq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:be-twotone" /></template>

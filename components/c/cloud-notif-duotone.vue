<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/p/pba3yvbri.css';
import '../../css/p/pq0a9ibqn.css';
import '../../css/i/ixc3re9iw.css';
import '../../css/q/qkwwjqbou.css';
import '../../css/v/vofee2bdi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="pba3yvbri"/><path class="pq0a9ibqn"/></g><path class="ixc3re9iw"/><path class="qkwwjqbou"/><path class="vofee2bdi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:cloud-notif-duotone" /></template>

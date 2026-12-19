<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/juun-ro-h.css';
import '../../css/l/lzj7dtfbe.css';
import '../../css/h/hf9qw3bvj.css';
import '../../css/p/pazhzhbqs.css';
import '../../css/x/xr86drboc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g class="juun-ro-h"><path class="lzj7dtfbe"/><path class="hf9qw3bvj"/></g><path class="pazhzhbqs"/><path class="xr86drboc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:messages-3-duotone" /></template>
